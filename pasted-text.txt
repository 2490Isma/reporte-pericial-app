const ComponentFunction = function() {
  // @section:imports @depends:[]
  var React = require('react');
  var useState = React.useState;
  var useEffect = React.useEffect;
  var useContext = React.useContext;
  var useMemo = React.useMemo;
  var useCallback = React.useCallback;
  var RN = require('react-native');
  var View = RN.View;
  var Text = RN.Text;
  var StyleSheet = RN.StyleSheet;
  var ScrollView = RN.ScrollView;
  var TouchableOpacity = RN.TouchableOpacity;
  var TextInput = RN.TextInput;
  var Modal = RN.Modal;
  var Alert = RN.Alert;
  var Platform = RN.Platform;
  var StatusBar = RN.StatusBar;
  var ActivityIndicator = RN.ActivityIndicator;
  var FlatList = RN.FlatList;
  var Dimensions = RN.Dimensions;
  var Linking = RN.Linking;
  var Icons = require('@expo/vector-icons');
  var MaterialIcons = Icons.MaterialIcons;
  var Ionicons = Icons.Ionicons;
  var createBottomTabNavigator = require('@react-navigation/bottom-tabs').createBottomTabNavigator;
  var useSafeAreaInsets = require('react-native-safe-area-context').useSafeAreaInsets;
  var platformHooks = require('platform-hooks');
  var useQuery = platformHooks.useQuery;
  var useMutation = platformHooks.useMutation;
  var useLocation = platformHooks.useLocation;
  var useShare = platformHooks.useShare;
  // @end:imports

  // @section:theme @depends:[]
  var primaryColor = '#1e40af';
  var accentColor = '#3b82f6';
  var backgroundColor = '#0f172a';
  var cardColor = '#1e293b';
  var surfaceColor = '#253048';
  var textPrimary = '#f1f5f9';
  var textSecondary = '#94a3b8';
  var successColor = '#22c55e';
  var warningColor = '#f59e0b';
  var dangerColor = '#ef4444';
  var borderColor = '#334155';
  var wordColor = '#2563eb';
  var whatsappColor = '#25D366';
  var designStyle = 'professional';
  // @end:theme

  // @section:layout-constants @depends:[]
  var TAB_MENU_HEIGHT = Platform.OS === 'web' ? 56 : 49;
  var SCROLL_EXTRA_PADDING = 16;
  var WEB_TAB_MENU_PADDING = 90;
  var FAB_SPACING = 16;
  var HEADER_HEIGHT = 60;
  var WIN_H = Dimensions.get('window').height;
  // @end:layout-constants

  // @section:data-constants @depends:[]
  var DEPS_DATA = {
    'Jefatura de Policia de Seguridad Brandsen.': [
      'Estacion de Policia Comunal Brandsen',
      'Destacamento Gomez',
      'Destacamento Jeppener',
      'Destacamento Altamirano',
      'Comando de Prevencion Rural Brandsen',
      'Comisaria de la Mujer y la Familia Brandsen',
      'Destacamento Vial Brandsen',
      'Destacamento Vial Samborombon',
      'Subdelegacion Departamental de Investigaciones Brandsen'
    ],
    'Jefatura de Policia de Seguridad General Paz.': [
      'Estacion de Policia Comunal General Paz',
      'Destacamento Loma Verde',
      'Destacamento Villanueva',
      'Comando de Prevencion Rural General Paz',
      'Comisaria de la Mujer y la Familia General Paz',
      'Destacamento Vial Brandsen',
      'Destacamento Vial Samborombon',
      'Subdelegacion Departamental de Investigaciones Brandsen'
    ]
  };
  var JEFATURAS = Object.keys(DEPS_DATA);
  var STICKERS = [
    { value: '🔴', label: '🔴 Homicidio' },
    { value: '🟣', label: '🟣 Femicidio' },
    { value: '🟢', label: '🟢 Robo' },
    { value: '🔵', label: '🔵 P.Policial' },
    { value: '🟡', label: '🟡 Culposas', id: 'culposas' },
    { value: '🟤', label: '🟤 Suicidio' },
    { value: '⚫', label: '⚫ ACM' }
  ];
  var UFI_OPTIONS = [
    'Unidad Funcional de Instruccion Descentralizada Brandsen - Departamento Judicial LA PLATA',
    'Ayudantia de Fiscal General Paz - Departamento Judicial LA PLATA'
  ];
  var TEXTO_ACCIDENTOLOGIA = 'FASE PRECEDENTE: \nFASE DE CONTACTO: \nPOSICION FINAL: \nINDICIOS ACCIDENTOLOGICOS: \nTIPO DE COLISION: ';
  var FIRMA_WA = '*FDO: CRIO MAYOR SIOME ARIEL. DELEGADO DEPARTAMENTAL POLICIA CIENTIFICA LA PLATA.-*';
  var FIRMA_DOC_TEXT = 'Federico A. Betanzos\nSubcomisario\nJefe Seccion Pericial BRANDSEN';
  // @end:data-constants

  // @section:navigation-setup @depends:[]
  var Tab = createBottomTabNavigator();
  // @end:navigation-setup

  // @section:ThemeContext @depends:[theme]
  var ThemeContext = React.createContext({ theme: { colors: {} }, darkMode: false, toggleDarkMode: function() {} });
  var ThemeProvider = function(props) {
    var darkModeState = useState(true);
    var darkMode = darkModeState[0];
    var setDarkMode = darkModeState[1];
    var theme = useMemo(function() {
      return {
        colors: {
          primary: primaryColor,
          accent: accentColor,
          background: backgroundColor,
          card: cardColor,
          surface: surfaceColor,
          textPrimary: textPrimary,
          textSecondary: textSecondary,
          border: borderColor,
          success: successColor,
          error: dangerColor,
          warning: warningColor,
          whatsapp: whatsappColor,
          word: wordColor
        }
      };
    }, []);
    var toggleDarkMode = useCallback(function() { setDarkMode(function(p) { return !p; }); }, []);
    var value = useMemo(function() { return { theme: theme, darkMode: darkMode, toggleDarkMode: toggleDarkMode }; }, [theme, darkMode, toggleDarkMode]);
    return React.createElement(ThemeContext.Provider, { value: value }, props.children);
  };
  var useTheme = function() { return useContext(ThemeContext); };
  // @end:ThemeContext

  // @section:EditContext @depends:[]
  var EditContext = React.createContext({ reportToEdit: null, setReportToEdit: function() {} });
  var EditProvider = function(props) {
    var editState = useState(null);
    var reportToEdit = editState[0];
    var setReportToEdit = editState[1];
    var value = useMemo(function() { return { reportToEdit: reportToEdit, setReportToEdit: setReportToEdit }; }, [reportToEdit]);
    return React.createElement(EditContext.Provider, { value: value }, props.children);
  };
  // @end:EditContext

  // @section:PickerModal @depends:[ThemeContext,styles]
  var PickerModal = function(props) {
    var visible = props.visible;
    var title = props.title;
    var options = props.options;
    var selected = props.selected;
    var onSelect = props.onSelect;
    var onClose = props.onClose;
    var insets = useSafeAreaInsets();
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var sheetH = Math.round(WIN_H * 0.65);
    return React.createElement(Modal, { visible: visible, transparent: true, animationType: 'slide', onRequestClose: onClose },
      React.createElement(View, { style: { flex: 1, justifyContent: 'flex-end', backgroundColor: 'rgba(0,0,0,0.6)' } },
        React.createElement(View, { style: { height: sheetH, backgroundColor: theme.colors.card, borderTopLeftRadius: 16, borderTopRightRadius: 16, paddingBottom: insets.bottom + 8 } },
          React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', padding: 16, borderBottomWidth: 1, borderBottomColor: theme.colors.border } },
            React.createElement(Text, { style: { color: theme.colors.textPrimary, fontWeight: 'bold', fontSize: 15 } }, title),
            React.createElement(TouchableOpacity, { onPress: onClose, componentId: 'picker-close-btn', style: { padding: 4 } },
              React.createElement(MaterialIcons, { name: 'close', size: 22, color: theme.colors.textSecondary })
            )
          ),
          React.createElement(ScrollView, { style: { flex: 1 } },
            options.map(function(opt, idx) {
              var isSelected = selected === opt;
              return React.createElement(TouchableOpacity, {
                key: String(idx),
                onPress: function() { onSelect(opt); onClose(); },
                componentId: 'picker-opt-' + idx,
                style: { flexDirection: 'row', alignItems: 'center', paddingHorizontal: 16, paddingVertical: 14, borderBottomWidth: 1, borderBottomColor: theme.colors.border, backgroundColor: isSelected ? theme.colors.surface : 'transparent' }
              },
                React.createElement(MaterialIcons, { name: isSelected ? 'radio-button-checked' : 'radio-button-unchecked', size: 20, color: isSelected ? theme.colors.accent : theme.colors.textSecondary, style: { marginRight: 12 } }),
                React.createElement(Text, { style: { color: isSelected ? theme.colors.accent : theme.colors.textPrimary, fontSize: 13, flex: 1 } }, opt)
              );
            })
          )
        )
      )
    );
  };
  // @end:PickerModal

  // @section:ImportModal @depends:[ThemeContext]
  var ImportModal = function(props) {
    var visible = props.visible;
    var onClose = props.onClose;
    var onImport = props.onImport;
    var insets = useSafeAreaInsets();
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var textState = useState('');
    var rawText = textState[0];
    var setRawText = textState[1];
    var sheetH = Math.round(WIN_H * 0.75);
    var handleImport = function() {
      if (!rawText.trim()) {
        Platform.OS === 'web' ? window.alert('Pegue el extracto policial primero.') : Alert.alert('Aviso', 'Pegue el extracto policial primero.');
        return;
      }
      var clean = function(t) { return t.replace(/\*/g, '').trim(); };
      var buscar = function(keywords) {
        for (var ki = 0; ki < keywords.length; ki++) {
          var regex = new RegExp(keywords[ki] + ':?\\s*(.*)', 'i');
          var m = rawText.match(regex);
          if (m && m[1] && m[1].trim().length > 1) { return clean(m[1].split('\n')[0]); }
        }
        return null;
      };
      var car = buscar(['CARATULA', 'IPP', 'HECHO', 'CAUSA']);
      var vic = buscar(['DENUNCIANTE', 'VICTIMA', 'DAMNIFICADO', 'VMA']);
      var imp = buscar(['CAUSANTE', 'IMPUTADO', 'APREHENDIDO', 'SINDICADO', 'CTA']);
      var lug = buscar(['LUGAR DEL HECHO', 'LUGAR', 'DOMICILIO']);
      var lefRaw = buscar(['LEF', 'ARA', 'LEF/ARA']);
      var sinMatch = rawText.match(/(?:SINTESIS|EXTRACTO|RESENA):?\s*([\s\S]*)/i);
      var sinVal = sinMatch ? sinMatch[1].trim() : null;
      var lefVal = null;
      if (lefRaw) {
        var n = lefRaw.replace(/[^\d]/g, '');
        lefVal = n.length === 5 ? ('4436-' + n + '-2026') : lefRaw.toUpperCase();
      }
      onImport({ caratula: car ? car.toUpperCase() : null, victima: vic ? vic : null, imputado: imp ? imp : null, lugar_hecho: lug ? lug : null, lef_ara: lefVal, sintesis: sinVal });
      setRawText('');
      onClose();
    };
    return React.createElement(Modal, { visible: visible, transparent: true, animationType: 'slide', onRequestClose: onClose },
      React.createElement(View, { style: { flex: 1, justifyContent: 'flex-end', backgroundColor: 'rgba(0,0,0,0.6)' } },
        React.createElement(View, { style: { height: sheetH, backgroundColor: theme.colors.card, borderTopLeftRadius: 16, borderTopRightRadius: 16, padding: 16, paddingBottom: insets.bottom + 16 } },
          React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', marginBottom: 12 } },
            React.createElement(Text, { style: { color: theme.colors.textPrimary, fontWeight: 'bold', fontSize: 15 } }, '📥 IMPORTAR DATOS POLICIALES'),
            React.createElement(TouchableOpacity, { onPress: onClose, componentId: 'import-close-btn' },
              React.createElement(MaterialIcons, { name: 'close', size: 22, color: theme.colors.textSecondary })
            )
          ),
          React.createElement(Text, { style: { color: theme.colors.textSecondary, fontSize: 12, marginBottom: 8 } }, 'Pegue el extracto policial. El sistema extraera caratula, victima, imputado, lugar y sintesis.'),
          React.createElement(TextInput, {
            value: rawText,
            onChangeText: setRawText,
            placeholder: 'Pegar extracto aqui...',
            placeholderTextColor: theme.colors.textSecondary,
            multiline: true,
            numberOfLines: 8,
            textAlignVertical: 'top',
            style: { flex: 1, backgroundColor: theme.colors.surface, color: theme.colors.textPrimary, borderRadius: 8, padding: 12, fontSize: 13, borderWidth: 1, borderColor: theme.colors.border, marginBottom: 12 },
            componentId: 'import-text-input'
          }),
          React.createElement(TouchableOpacity, { onPress: handleImport, style: { backgroundColor: accentColor, borderRadius: 8, padding: 14, alignItems: 'center' }, componentId: 'import-confirm-btn' },
            React.createElement(Text, { style: { color: '#fff', fontWeight: 'bold', fontSize: 15 } }, 'EXTRAER DATOS')
          )
        )
      )
    );
  };
  // @end:ImportModal

  // @section:DatePickerInput @depends:[styles]
  var DatePickerInput = function(props) {
    var parsed = props.value ? props.value.split('-') : null;
    var nowYear = new Date().getFullYear();
    var nowMonth = new Date().getMonth() + 1;
    var nowDay = new Date().getDate();
    var initYear = parsed ? parseInt(parsed[0], 10) : nowYear;
    var initMonth = parsed ? parseInt(parsed[1], 10) : nowMonth;
    var initDay = parsed ? parseInt(parsed[2], 10) : nowDay;
    var showState = useState(false);
    var showPicker = showState[0];
    var setShow = showState[1];
    var yearState = useState(initYear);
    var selYear = yearState[0];
    var setSelYear = yearState[1];
    var monthState = useState(initMonth);
    var selMonth = monthState[0];
    var setSelMonth = monthState[1];
    var dayState = useState(initDay);
    var selDay = dayState[0];
    var setSelDay = dayState[1];
    useEffect(function() {
      var maxDay = new Date(selYear, selMonth, 0).getDate();
      if (selDay > maxDay) { setSelDay(maxDay); }
    }, [selYear, selMonth]);
    var pad = function(n) { return n < 10 ? '0' + n : String(n); };
    var handleConfirm = function() {
      if (props.onChange) { props.onChange(selYear + '-' + pad(selMonth) + '-' + pad(selDay)); }
      setShow(false);
    };
    var displayValue = props.value ? (pad(selMonth) + '/' + pad(selDay) + '/' + selYear) : (props.placeholder || 'Seleccionar fecha');
    if (Platform.OS === 'web') {
      return React.createElement('input', { type: 'date', value: props.value || '', onChange: function(e) { if (props.onChange) { props.onChange(e.target.value); } }, style: { padding: 10, border: '1px solid ' + borderColor, borderRadius: 6, fontSize: 14, width: '100%', boxSizing: 'border-box', color: textPrimary, backgroundColor: surfaceColor, outline: 'none' } });
    }
    var MONTHS = ['Ene','Feb','Mar','Abr','May','Jun','Jul','Ago','Sep','Oct','Nov','Dic'];
    var years = []; for (var y = nowYear - 5; y <= nowYear + 5; y++) { years.push(y); }
    var daysInMonth = new Date(selYear, selMonth, 0).getDate();
    var days = []; for (var d = 1; d <= daysInMonth; d++) { days.push(d); }
    var colStyle = { flex: 1, maxHeight: 160 };
    var itSty = function(a) { return { paddingVertical: 9, alignItems: 'center', backgroundColor: a ? '#1e3a5f' : 'transparent' }; };
    var itTxt = function(a) { return { fontSize: 14, color: a ? accentColor : textPrimary, fontWeight: a ? 'bold' : 'normal' }; };
    return React.createElement(View, { componentId: props.componentId },
      React.createElement(TouchableOpacity, { onPress: function() { setShow(true); }, style: { flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', borderWidth: 1, borderColor: borderColor, borderRadius: 6, paddingHorizontal: 12, paddingVertical: 10, backgroundColor: surfaceColor } },
        React.createElement(Text, { style: { fontSize: 14, color: props.value ? textPrimary : textSecondary } }, displayValue),
        React.createElement(MaterialIcons, { name: 'event', size: 18, color: textSecondary })
      ),
      React.createElement(Modal, { visible: showPicker, transparent: true, animationType: 'slide', onRequestClose: function() { setShow(false); } },
        React.createElement(View, { style: { flex: 1, justifyContent: 'flex-end', backgroundColor: 'rgba(0,0,0,0.5)' } },
          React.createElement(View, { style: { backgroundColor: cardColor, borderTopLeftRadius: 18, borderTopRightRadius: 18, padding: 18, paddingBottom: 32 } },
            React.createElement(Text, { style: { color: textPrimary, fontWeight: 'bold', fontSize: 16, textAlign: 'center', marginBottom: 14 } }, 'Seleccionar Fecha'),
            React.createElement(View, { style: { flexDirection: 'row', borderRadius: 8, overflow: 'hidden' } },
              React.createElement(ScrollView, { style: colStyle, showsVerticalScrollIndicator: false },
                MONTHS.map(function(m, i) { var a = selMonth === i + 1; return React.createElement(TouchableOpacity, { key: String(i), onPress: function() { setSelMonth(i + 1); }, style: itSty(a) }, React.createElement(Text, { style: itTxt(a) }, m)); })
              ),
              React.createElement(ScrollView, { style: colStyle, showsVerticalScrollIndicator: false },
                days.map(function(dd) { var a = selDay === dd; return React.createElement(TouchableOpacity, { key: String(dd), onPress: function() { setSelDay(dd); }, style: itSty(a) }, React.createElement(Text, { style: itTxt(a) }, String(dd))); })
              ),
              React.createElement(ScrollView, { style: colStyle, showsVerticalScrollIndicator: false },
                years.map(function(yr) { var a = selYear === yr; return React.createElement(TouchableOpacity, { key: String(yr), onPress: function() { setSelYear(yr); }, style: itSty(a) }, React.createElement(Text, { style: itTxt(a) }, String(yr))); })
              )
            ),
            React.createElement(TouchableOpacity, { onPress: handleConfirm, style: { backgroundColor: accentColor, borderRadius: 10, padding: 13, alignItems: 'center', marginTop: 14 } },
              React.createElement(Text, { style: { color: '#fff', fontWeight: 'bold', fontSize: 15 } }, 'Confirmar')
            ),
            React.createElement(TouchableOpacity, { onPress: function() { setShow(false); }, style: { padding: 12, alignItems: 'center', marginTop: 4 } },
              React.createElement(Text, { style: { color: textSecondary, fontSize: 14 } }, 'Cancelar')
            )
          )
        )
      )
    );
  };
  // @end:DatePickerInput

  // @section:FormScreen-state @depends:[ThemeContext,EditContext]
  var useFormState = function() {
    var themeCtx = useTheme();
    var editCtx = useContext(EditContext);
    var caratulaState = useState('');
    var dcoState = useState('---');
    var lefState = useState('4436-00000-2026');
    var fechaState = useState('');
    var hSolState = useState('');
    var hSalState = useState('');
    var hFinState = useState('');
    var victimaState = useState('Apellido y Nombre, xx anios, DNI N. 00.000.000, domicilio....., estado civil etc.');
    var imputadoState = useState('NEGATIVO, SE DESCONOCE');
    var jefaturaState = useState('');
    var dependenciaState = useState('');
    var ufiState = useState(UFI_OPTIONS[0]);
    var lugarState = useState('');
    var gpsState = useState('');
    var sintesisState = useState('Se ampliara.-');
    var laborState = useState('');
    var stickersState = useState([]);
    var modoEdicionState = useState(false);
    var showLaborState = useState(false);
    var loadingGpsState = useState(false);
    var showPickerJefState = useState(false);
    var showPickerDepState = useState(false);
    var showPickerUfiState = useState(false);
    var showImportState = useState(false);
    var savingState = useState(false);
    return {
      theme: themeCtx.theme,
      editCtx: editCtx,
      caratula: caratulaState[0], setCaratula: caratulaState[1],
      dco: dcoState[0], setDco: dcoState[1],
      lef: lefState[0], setLef: lefState[1],
      fecha: fechaState[0], setFecha: fechaState[1],
      hSol: hSolState[0], setHSol: hSolState[1],
      hSal: hSalState[0], setHSal: hSalState[1],
      hFin: hFinState[0], setHFin: hFinState[1],
      victima: victimaState[0], setVictima: victimaState[1],
      imputado: imputadoState[0], setImputado: imputadoState[1],
      jefatura: jefaturaState[0], setJefatura: jefaturaState[1],
      dependencia: dependenciaState[0], setDependencia: dependenciaState[1],
      ufi: ufiState[0], setUfi: ufiState[1],
      lugar: lugarState[0], setLugar: lugarState[1],
      gps: gpsState[0], setGps: gpsState[1],
      sintesis: sintesisState[0], setSintesis: sintesisState[1],
      labor: laborState[0], setLabor: laborState[1],
      stickers: stickersState[0], setStickers: stickersState[1],
      modoEdicion: modoEdicionState[0], setModoEdicion: modoEdicionState[1],
      showLabor: showLaborState[0], setShowLabor: showLaborState[1],
      loadingGps: loadingGpsState[0], setLoadingGps: loadingGpsState[1],
      showPickerJef: showPickerJefState[0], setShowPickerJef: showPickerJefState[1],
      showPickerDep: showPickerDepState[0], setShowPickerDep: showPickerDepState[1],
      showPickerUfi: showPickerUfiState[0], setShowPickerUfi: showPickerUfiState[1],
      showImport: showImportState[0], setShowImport: showImportState[1],
      saving: savingState[0], setSaving: savingState[1]
    };
  };
  // @end:FormScreen-state

  // @section:FormScreen-handlers @depends:[FormScreen-state]
  var buildReportData = function(s) {
    var formatHora = function(v) {
      var val = v.trim();
      if (!val || val === '---') return '---';
      if (/^\d{3,4}$/.test(val)) {
        if (val.length === 3) { val = '0' + val; }
        return val.substring(0, 2) + ':' + val.substring(2);
      }
      return val;
    };
    var car = s.caratula ? ('"' + s.caratula.toUpperCase() + '"') : '---';
    var seccional = s.jefatura ? (s.jefatura + ' - ' + (s.dependencia || '---')) : '---';
    var fechaDisplay = s.fecha ? (function() { var p = s.fecha.split('-'); return (p[2] || '--') + '/' + (p[1] || '--') + '/' + (p[0] || '----'); })() : '---';
    return {
      car: car, caratulaRaw: s.caratula,
      dco: s.dco || '---',
      lef: s.lef || '4436-00000-2026',
      fecha: fechaDisplay,
      hSol: formatHora(s.hSol),
      hSal: formatHora(s.hSal),
      hFin: formatHora(s.hFin),
      vic: s.victima || '---',
      imp: s.imputado || '---',
      seccional: seccional,
      ufi: s.ufi || '---',
      lugar: s.lugar ? s.lugar.toUpperCase() : '---',
      gps: s.gps || '---',
      sin: s.sintesis || '',
      lab: s.labor ? s.labor.replace(/\*/g, '') : '',
      tituloLabor: s.modoEdicion ? 'LABOR PERICIAL Y EVIDENCIAS' : 'LABOR DESARROLLADA',
      stickersStr: s.stickers.length > 0 ? s.stickers.join('') : ''
    };
  };

  var buildWhatsappMsg = function(d) {
    var msg = (d.stickersStr ? d.stickersStr + '\n' : '') +
      '*CCR CENTRO*\n*DDPC LA PLATA - SPD BRANDSEN*\n' +
      '*CARATULA:* ' + d.car + '\n' +
      '*FECHA:* ' + d.fecha + '\n' +
      '*DCO:* ' + d.dco + '\n' +
      '*LEF/ARA:* ' + d.lef + '\n' +
      '*HORA DE SOLICITUD:* ' + d.hSol + '\n' +
      '*HORA DE SALIDA:* ' + d.hSal + '\n' +
      '*HORA DE FINALIZACION:* ' + d.hFin + '\n' +
      '*VICTIMA:* ' + d.vic + '\n' +
      '*IMPUTADO:* ' + d.imp + '\n' +
      '*SECCIONAL ACTUANTE:* ' + d.seccional + '\n' +
      '*UFI INTERVINIENDO:* ' + d.ufi + '\n' +
      '*LUGAR DEL HECHO:* ' + d.lugar + '\n' +
      '*GPS:* ' + d.gps + '\n' +
      '*SINTESIS DEL HECHO:* ' + d.sin;
    if (d.lab) { msg = msg + '\n*' + d.tituloLabor + ':*\n' + d.lab; }
    msg = msg + '\n\n' + FIRMA_WA;
    return msg;
  };

  var buildWordHTML = function(d) {
    var labHTML = d.lab ? ('<p><b>' + d.tituloLabor + ':</b><br>' + d.lab.replace(/\n/g, '<br>') + '</p>') : '';
    return '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Reporte Pericial</title>' +
      '<style>body{font-family:Arial,sans-serif;font-size:12pt;line-height:1.5;color:#000;margin:2cm;}' +
      'p{margin:0 0 8pt 0;padding:0;text-align:justify;}' +
      '.firma{margin-top:50px;text-align:right;}.firma-bloque{display:inline-block;text-align:center;font-size:8pt;width:280px;}</style>' +
      '</head><body>' +
      '<p><b>CCR CENTRO</b></p>' +
      '<p><b>DDPC LA PLATA - SPD BRANDSEN</b></p>' +
      '<p><b>CARATULA:</b> ' + d.car + '</p>' +
      '<p><b>FECHA:</b> ' + d.fecha + '</p>' +
      '<p><b>DCO:</b> ' + d.dco + '</p>' +
      '<p><b>LEF/ARA:</b> ' + d.lef + '</p>' +
      '<p><b>HORA DE SOLICITUD:</b> ' + d.hSol + '</p>' +
      '<p><b>HORA DE SALIDA:</b> ' + d.hSal + '</p>' +
      '<p><b>HORA DE FINALIZACION:</b> ' + d.hFin + '</p>' +
      '<p><b>VICTIMA:</b> ' + d.vic + '</p>' +
      '<p><b>IMPUTADO:</b> ' + d.imp + '</p>' +
      '<p><b>SECCIONAL ACTUANTE:</b> ' + d.seccional + '</p>' +
      '<p><b>UFI INTERVINIENDO:</b> ' + d.ufi + '</p>' +
      '<p><b>LUGAR DEL HECHO:</b> ' + d.lugar + '</p>' +
      '<p><b>GPS:</b> ' + d.gps + '</p>' +
      '<p><b>SINTESIS DEL HECHO:</b><br>' + d.sin.replace(/\n/g, '<br>') + '</p>' +
      labHTML +
      '<div class="firma"><div class="firma-bloque">' + FIRMA_DOC_TEXT.replace(/\n/g, '<br>') + '</div></div>' +
      '</body></html>';
  };

  var buildPlainTextReport = function(d) {
    var lines = [
      'CCR CENTRO',
      'DDPC LA PLATA - SPD BRANDSEN',
      '',
      'CARATULA: ' + d.car,
      'FECHA: ' + d.fecha,
      'DCO: ' + d.dco,
      'LEF/ARA: ' + d.lef,
      'HORA DE SOLICITUD: ' + d.hSol,
      'HORA DE SALIDA: ' + d.hSal,
      'HORA DE FINALIZACION: ' + d.hFin,
      'VICTIMA: ' + d.vic,
      'IMPUTADO: ' + d.imp,
      'SECCIONAL ACTUANTE: ' + d.seccional,
      'UFI INTERVINIENDO: ' + d.ufi,
      'LUGAR DEL HECHO: ' + d.lugar,
      'GPS: ' + d.gps,
      'SINTESIS DEL HECHO: ' + d.sin
    ];
    if (d.lab) { lines.push(''); lines.push(d.tituloLabor + ':'); lines.push(d.lab); }
    lines.push('');
    lines.push(FIRMA_DOC_TEXT);
    return lines.join('\n');
  };

      var handleExportText = function() {
      var d = buildReportData(s);
      var plainText = buildPlainTextReport(d);
      var nombreMobile = 'Reporte_' + (d.lef || 'S-LEF');
      if (Platform.OS === 'web') {
        var blob = new Blob([plainText], { type: 'text/plain;charset=utf-8' });
        var url = URL.createObjectURL(blob);
        var a = document.createElement('a');
        a.href = url;
        a.download = nombreMobile + '.txt';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      } else {
        shareFunc({ message: plainText, title: nombreMobile }).then(function(result) {
          if (result && result.error) {
            Alert.alert('Error', result.error);
          }
        }).catch(function(err) {
          Alert.alert('Error', 'No se pudo compartir el reporte.');
        });
      }
    };

    var handleExportTextShare = function() {
      var d = buildReportData(s);
      var plainText = buildPlainTextReport(d);
      var nombreMobile = 'Reporte_' + (d.lef || 'S-LEF');
      if (Platform.OS === 'web') {
        var blob = new Blob([plainText], { type: 'text/plain;charset=utf-8' });
        var url = URL.createObjectURL(blob);
        var a = document.createElement('a');
        a.href = url;
        a.download = nombreMobile + '.txt';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      } else {
        shareFunc({ message: plainText, title: nombreMobile }).then(function(result) {
          if (result && result.error) {
            Alert.alert('Error', result.error);
          }
        }).catch(function(err) {
          Alert.alert('Error', 'No se pudo compartir el reporte.');
        });
      }
    };
  // @end:FormScreen-handlers

  // @section:FormScreen @depends:[FormScreen-state,FormScreen-handlers,DatePickerInput,PickerModal,ImportModal,ThemeContext,styles]
  var FormScreen = function(props) {
    var navigation = props.navigation;
    var s = useFormState();
    var insets = useSafeAreaInsets();
    var locHook = useLocation();
    var getCurrentLocation = locHook.getCurrentLocation;
    var shareHook = useShare();
    var shareFunc = shareHook.share;
    var insertReporte = useMutation('reportes', 'insert');
    var insertMutate = insertReporte.mutate;
    var updateReporte = useMutation('reportes', 'update');
    var updateMutate = updateReporte.mutate;

    useEffect(function() {
      if (s.editCtx.reportToEdit) {
        var r = s.editCtx.reportToEdit;
        s.setCaratula(r.caratula || '');
        s.setDco(r.dco || '---');
        s.setLef(r.lef_ara || '4436-00000-2026');
        s.setFecha(r.fecha_hecho || '');
        s.setHSol(r.hora_solicitud || '');
        s.setHSal(r.hora_salida || '');
        s.setHFin(r.hora_finalizacion || '');
        s.setVictima(r.victima || '');
        s.setImputado(r.imputado || '');
        s.setJefatura(r.jefatura || '');
        s.setDependencia(r.dependencia || '');
        s.setUfi(r.ufi_interviniendo || UFI_OPTIONS[0]);
        s.setLugar(r.lugar_hecho || '');
        s.setGps(r.coordenadas_gps || '');
        s.setSintesis(r.sintesis || 'Se ampliara.-');
        s.setLabor(r.labor_pericial || '');
        var stks = r.clasificacion_delitos ? (Array.isArray(r.clasificacion_delitos) ? r.clasificacion_delitos : []) : [];
        s.setStickers(stks);
        var esCulposas = stks.indexOf('🟡') >= 0;
        if (esCulposas && (!r.labor_pericial || r.labor_pericial.trim() === '')) { s.setLabor(TEXTO_ACCIDENTOLOGIA); }
        s.setModoEdicion(true);
        s.setShowLabor(true);
        s.editCtx.setReportToEdit(null);
      }
    }, [s.editCtx.reportToEdit]);

    var handleToggleSticker = function(val) {
      s.setStickers(function(prev) {
        var idx = prev.indexOf(val);
        if (idx >= 0) { return prev.filter(function(v) { return v !== val; }); }
        var next = prev.concat([val]);
        var esCulposas = next.indexOf('🟡') >= 0;
        if (esCulposas) { s.setShowLabor(true); if (!s.labor.trim()) { s.setLabor(TEXTO_ACCIDENTOLOGIA); } }
        return next;
      });
    };

    var handleGPS = function() {
      s.setLoadingGps(true);
      s.setGps('Obteniendo...');
      getCurrentLocation().then(function(result) {
        s.setLoadingGps(false);
        if (result.error) {
          s.setGps('');
          Platform.OS === 'web' ? window.alert('Error GPS: ' + result.error) : Alert.alert('GPS', result.error);
          return;
        }
        s.setGps(result.latitude.toFixed(6) + ', ' + result.longitude.toFixed(6));
      });
    };

    var handleImportData = function(data) {
      if (data.caratula) { s.setCaratula(data.caratula); }
      if (data.victima) { s.setVictima(data.victima); }
      if (data.imputado) { s.setImputado(data.imputado); }
      if (data.lugar_hecho) { s.setLugar(data.lugar_hecho); }
      if (data.lef_ara) { s.setLef(data.lef_ara); }
      if (data.sintesis) { s.setSintesis(data.sintesis); }
    };

    var handleSendWhatsApp = function() {
      var d = buildReportData(s);
      var msg = buildWhatsappMsg(d);
      var url = 'https://wa.me/?text=' + encodeURIComponent(msg);
      Linking.openURL(url).catch(function() {
        Platform.OS === 'web' ? window.alert('No se pudo abrir WhatsApp.') : Alert.alert('Error', 'No se pudo abrir WhatsApp.');
      });
      var dbData = {
        caratula: s.caratula, dco: s.dco, lef_ara: s.lef,
        fecha_hecho: s.fecha, hora_solicitud: s.hSol, hora_salida: s.hSal, hora_finalizacion: s.hFin,
        victima: s.victima, imputado: s.imputado, jefatura: s.jefatura, dependencia: s.dependencia,
        ufi_interviniendo: s.ufi, lugar_hecho: s.lugar, coordenadas_gps: s.gps,
        sintesis: s.sintesis, labor_pericial: s.labor,
        clasificacion_delitos: s.stickers
      };
      insertMutate(dbData).catch(function() {});
    };

    var handleExportText = function() {
      var d = buildReportData(s);
      var plainText = buildPlainTextReport(d);
      var nombreMobile = 'Reporte_' + (d.lef || 'S-LEF');
      if (Platform.OS === 'web') {
        var blob = new Blob([plainText], { type: 'text/plain;charset=utf-8' });
        var url = URL.createObjectURL(blob);
        var a = document.createElement('a');
        a.href = url;
        a.download = nombreMobile + '.txt';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      } else {
        shareFunc({ message: plainText, title: nombreMobile }).then(function(result) {
          if (result && result.error) {
            Alert.alert('Error', result.error);
          }
        }).catch(function(err) {
          Alert.alert('Error', 'No se pudo compartir el reporte.');
        });
      }
    };

    var handleExportWord = function() {
      var d = buildReportData(s);
      if (Platform.OS === 'web') {
        var htmlContent = buildWordHTML(d);
        var nombreArchivo = 'Reporte_' + (d.lef || 'S-LEF') + '.doc';
        try {
          var BlobClass = window.Blob;
          var blob = new BlobClass(['\uFEFF' + htmlContent], { type: 'application/msword;charset=utf-8' });
          var url = window.URL.createObjectURL(blob);
          var a = window.document.createElement('a');
          a.href = url; a.download = nombreArchivo;
          window.document.body.appendChild(a); a.click();
          window.document.body.removeChild(a);
          window.URL.revokeObjectURL(url);
        } catch (e) {
          window.alert('Error al generar Word: ' + e.message);
        }
      } else {
        var plainText = buildPlainTextReport(d);
        var nombreMobile = 'Reporte_' + (d.lef || 'S-LEF');
        shareFunc({ message: plainText, title: nombreMobile }).then(function(result) {
          if (result && result.error) {
            Alert.alert('Error', result.error);
          }
        }).catch(function(err) {
          Alert.alert('Error', 'No se pudo compartir el reporte.');
        });
      }
    };

    var handleClear = function() {
      var doReset = function() {
        s.setCaratula(''); s.setDco('---'); s.setLef('4436-00000-2026');
        s.setFecha(''); s.setHSol(''); s.setHSal(''); s.setHFin('');
        s.setVictima('Apellido y Nombre, xx anios, DNI N. 00.000.000, domicilio....., estado civil etc.');
        s.setImputado('NEGATIVO, SE DESCONOCE'); s.setJefatura(''); s.setDependencia('');
        s.setUfi(UFI_OPTIONS[0]); s.setLugar(''); s.setGps('');
        s.setSintesis('Se ampliara.-'); s.setLabor('');
        s.setStickers([]); s.setModoEdicion(false); s.setShowLabor(false);
      };
      Platform.OS === 'web' ? (window.confirm('Limpiar todos los campos?') && doReset()) : Alert.alert('Limpiar', 'Desea limpiar todos los campos?', [{ text: 'Cancelar' }, { text: 'Limpiar', onPress: doReset }]);
    };

    var deps4Jef = s.jefatura && DEPS_DATA[s.jefatura] ? DEPS_DATA[s.jefatura] : [];
    var scrollH = Platform.OS === 'web' ? (WIN_H - insets.top - insets.bottom - HEADER_HEIGHT) : undefined;
    var scrollStyle = Platform.OS === 'web' ? { height: scrollH, overflow: 'auto' } : { flex: 1 };
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var theme = s.theme;

    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.colors.background }, componentId: 'form-screen' },
      React.createElement(View, { style: { backgroundColor: theme.colors.card, paddingTop: insets.top, height: HEADER_HEIGHT + insets.top, flexDirection: 'row', alignItems: 'center', paddingHorizontal: 14, borderBottomWidth: 1, borderBottomColor: theme.colors.border }, componentId: 'form-header' },
        React.createElement(MaterialIcons, { name: 'assignment', size: 22, color: theme.colors.accent, style: { marginRight: 8 } }),
        React.createElement(Text, { style: { color: theme.colors.textPrimary, fontWeight: 'bold', fontSize: 16, flex: 1 }, componentId: 'form-title' }, 'NUEVO REPORTE PERICIAL'),
        s.modoEdicion && React.createElement(View, { style: { backgroundColor: '#1d4ed8', paddingHorizontal: 8, paddingVertical: 3, borderRadius: 10 } },
          React.createElement(Text, { style: { color: '#fff', fontSize: 10, fontWeight: 'bold' } }, 'EDICION')
        )
      ),
      React.createElement(ScrollView, { style: scrollStyle, contentContainerStyle: { paddingTop: 14, paddingBottom: scrollBottomPadding, paddingHorizontal: 12 } },
        React.createElement(TouchableOpacity, { onPress: function() { s.setShowImport(true); }, style: { backgroundColor: '#0f3460', borderWidth: 1, borderColor: accentColor, borderRadius: 8, padding: 12, alignItems: 'center', marginBottom: 14, flexDirection: 'row', justifyContent: 'center' }, componentId: 'import-btn' },
          React.createElement(MaterialIcons, { name: 'file-download', size: 18, color: accentColor, style: { marginRight: 8 } }),
          React.createElement(Text, { style: { color: accentColor, fontWeight: 'bold', fontSize: 13 } }, 'IMPORTAR DATOS (POLICIAL)')
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 8 }, componentId: 'stickers-label' }, '🛑 CLASIFICACION (STICKERS)'),
        React.createElement(View, { style: { flexDirection: 'row', flexWrap: 'wrap', gap: 6, marginBottom: 14, paddingBottom: 14, borderBottomWidth: 1, borderBottomColor: borderColor } },
          STICKERS.map(function(sk) {
            var isOn = s.stickers.indexOf(sk.value) >= 0;
            return React.createElement(TouchableOpacity, {
              key: sk.value,
              onPress: function() { handleToggleSticker(sk.value); },
              componentId: 'sticker-' + sk.value,
              style: { paddingHorizontal: 10, paddingVertical: 7, borderRadius: 20, borderWidth: 2, borderColor: isOn ? accentColor : borderColor, backgroundColor: isOn ? '#1e3a5f' : cardColor, marginRight: 4, marginBottom: 4 }
            }, React.createElement(Text, { style: { color: isOn ? textPrimary : textSecondary, fontSize: 12, fontWeight: isOn ? 'bold' : 'normal' } }, sk.label));
          })
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '📌 Caratula'),
        React.createElement(TextInput, { value: s.caratula, onChangeText: s.setCaratula, placeholder: 'Escribir caratula aqui...', placeholderTextColor: textSecondary, autoCapitalize: 'characters', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor, marginBottom: 10 }, componentId: 'input-caratula' }),

        React.createElement(View, { style: { flexDirection: 'row', gap: 8, marginBottom: 10 } },
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '🔢 DCO'),
            React.createElement(TextInput, { value: s.dco, onChangeText: s.setDco, placeholder: 'DCO', placeholderTextColor: textSecondary, style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor }, componentId: 'input-dco' })
          ),
          React.createElement(View, { style: { flex: 2 } },
            React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '🔢 LEF/ARA'),
            React.createElement(TextInput, { value: s.lef, onChangeText: s.setLef, placeholder: '4436-00000-2026', placeholderTextColor: textSecondary, style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor }, componentId: 'input-lef' })
          )
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '📅 FECHA DEL HECHO'),
        React.createElement(DatePickerInput, { value: s.fecha, onChange: s.setFecha, placeholder: 'Seleccionar fecha del hecho', componentId: 'input-fecha' }),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginTop: 10, marginBottom: 4 } }, '⏰ HORARIOS (SOLICITUD / SALIDA / FINALIZACION)'),
        React.createElement(View, { style: { flexDirection: 'row', gap: 6, marginBottom: 10 } },
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(TextInput, { value: s.hSol, onChangeText: s.setHSol, placeholder: 'Solicitud', placeholderTextColor: textSecondary, keyboardType: 'numeric', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 12, borderWidth: 1, borderColor: borderColor }, componentId: 'input-hsol' })
          ),
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(TextInput, { value: s.hSal, onChangeText: s.setHSal, placeholder: 'Salida', placeholderTextColor: textSecondary, keyboardType: 'numeric', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 12, borderWidth: 1, borderColor: borderColor }, componentId: 'input-hsal' })
          ),
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(TextInput, { value: s.hFin, onChangeText: s.setHFin, placeholder: 'Finalizacion', placeholderTextColor: textSecondary, keyboardType: 'numeric', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 12, borderWidth: 1, borderColor: borderColor }, componentId: 'input-hfin' })
          )
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '👤 VICTIMA'),
        React.createElement(TextInput, { value: s.victima, onChangeText: s.setVictima, placeholder: 'Datos de la victima...', placeholderTextColor: textSecondary, multiline: true, numberOfLines: 3, textAlignVertical: 'top', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor, minHeight: 70, marginBottom: 8 }, componentId: 'input-victima' }),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '🔎 IMPUTADO'),
        React.createElement(TextInput, { value: s.imputado, onChangeText: s.setImputado, placeholder: 'Datos del imputado o NEGATIVO...', placeholderTextColor: textSecondary, multiline: true, numberOfLines: 3, textAlignVertical: 'top', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor, minHeight: 70, marginBottom: 10 }, componentId: 'input-imputado' }),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '🏛️ JEFATURA'),
        React.createElement(TouchableOpacity, { onPress: function() { s.setShowPickerJef(true); }, style: { backgroundColor: surfaceColor, borderRadius: 6, padding: 10, borderWidth: 1, borderColor: borderColor, flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', marginBottom: 8 }, componentId: 'picker-jefatura-btn' },
          React.createElement(Text, { style: { color: s.jefatura ? textPrimary : textSecondary, fontSize: 13, flex: 1 } }, s.jefatura || '--- Seleccionar Jefatura ---'),
          React.createElement(MaterialIcons, { name: 'arrow-drop-down', size: 22, color: textSecondary })
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '🏢 DEPENDENCIA'),
        React.createElement(TouchableOpacity, { onPress: function() { if (deps4Jef.length > 0) { s.setShowPickerDep(true); } }, style: { backgroundColor: surfaceColor, borderRadius: 6, padding: 10, borderWidth: 1, borderColor: borderColor, flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', marginBottom: 10, opacity: deps4Jef.length > 0 ? 1 : 0.5 }, componentId: 'picker-dep-btn' },
          React.createElement(Text, { style: { color: s.dependencia ? textPrimary : textSecondary, fontSize: 13, flex: 1 } }, s.dependencia || (s.jefatura ? '--- Seleccionar Dependencia ---' : '--- Seleccione jefatura primero ---')),
          React.createElement(MaterialIcons, { name: 'arrow-drop-down', size: 22, color: textSecondary })
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '⚖️ UFI INTERVINIENDO'),
        React.createElement(TouchableOpacity, { onPress: function() { s.setShowPickerUfi(true); }, style: { backgroundColor: surfaceColor, borderRadius: 6, padding: 10, borderWidth: 1, borderColor: borderColor, flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', marginBottom: 10 }, componentId: 'picker-ufi-btn' },
          React.createElement(Text, { style: { color: textPrimary, fontSize: 12, flex: 1 }, numberOfLines: 2 }, s.ufi || UFI_OPTIONS[0]),
          React.createElement(MaterialIcons, { name: 'arrow-drop-down', size: 22, color: textSecondary })
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '📍 LUGAR DEL HECHO'),
        React.createElement(TextInput, { value: s.lugar, onChangeText: s.setLugar, placeholder: 'Lugar del hecho...', placeholderTextColor: textSecondary, style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor, marginBottom: 8 }, componentId: 'input-lugar' }),
        React.createElement(View, { style: { flexDirection: 'row', gap: 8, marginBottom: 10 } },
          React.createElement(TextInput, { value: s.gps, onChangeText: s.setGps, placeholder: 'Coordenadas GPS...', placeholderTextColor: textSecondary, style: { flex: 1, backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor }, componentId: 'input-gps' }),
          React.createElement(TouchableOpacity, { onPress: handleGPS, disabled: s.loadingGps, style: { backgroundColor: '#065f46', borderRadius: 6, padding: 10, alignItems: 'center', justifyContent: 'center', minWidth: 70, borderWidth: 1, borderColor: successColor }, componentId: 'gps-auto-btn' },
            s.loadingGps ? React.createElement(ActivityIndicator, { size: 'small', color: successColor }) : React.createElement(Text, { style: { color: successColor, fontSize: 11, fontWeight: 'bold' } }, '📍 GPS')
          )
        ),

        React.createElement(Text, { style: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 } }, '📝 SINTESIS DEL HECHO'),
        React.createElement(TextInput, { value: s.sintesis, onChangeText: s.setSintesis, placeholder: 'Sintesis del hecho...', placeholderTextColor: textSecondary, multiline: true, numberOfLines: 6, textAlignVertical: 'top', style: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor, minHeight: 120, marginBottom: 10 }, componentId: 'input-sintesis' }),

        React.createElement(TouchableOpacity, { onPress: function() { s.setShowLabor(function(p) { return !p; }); }, style: { flexDirection: 'row', alignItems: 'center', backgroundColor: '#064e3b', borderRadius: 8, padding: 10, marginBottom: 8, borderWidth: 1, borderColor: successColor }, componentId: 'toggle-labor-btn' },
          React.createElement(MaterialIcons, { name: s.showLabor ? 'keyboard-arrow-up' : 'keyboard-arrow-down', size: 20, color: successColor, style: { marginRight: 8 } }),
          React.createElement(Text, { style: { color: successColor, fontWeight: 'bold', fontSize: 13 } }, s.modoEdicion ? '📑 LABOR PERICIAL Y EVIDENCIAS' : '📑 LABOR DESARROLLADA (PERICIA)')
        ),
        s.showLabor && React.createElement(View, { style: { backgroundColor: '#0a2d22', borderRadius: 8, padding: 10, marginBottom: 14, borderLeftWidth: 4, borderLeftColor: successColor } },
          React.createElement(TextInput, { value: s.labor, onChangeText: s.setLabor, placeholder: 'Detalle de la labor pericial desarrollada...', placeholderTextColor: textSecondary, multiline: true, numberOfLines: 8, textAlignVertical: 'top', style: { backgroundColor: 'transparent', color: textPrimary, fontSize: 13, minHeight: 180 }, componentId: 'input-labor' })
        ),

        React.createElement(TouchableOpacity, { onPress: handleSendWhatsApp, style: { backgroundColor: whatsappColor, borderRadius: 10, padding: 15, alignItems: 'center', marginBottom: 10, flexDirection: 'row', justifyContent: 'center' }, componentId: 'btn-whatsapp' },
          React.createElement(MaterialIcons, { name: 'send', size: 20, color: '#fff', style: { marginRight: 8 } }),
          React.createElement(Text, { style: { color: '#fff', fontWeight: 'bold', fontSize: 15, textTransform: 'uppercase' } }, s.modoEdicion ? '🔄 ACTUALIZAR Y ENVIAR WHATSAPP' : '🚀 ENVIAR WHATSAPP')
        ),
        React.createElement(TouchableOpacity, { onPress: handleExportTextShare, style: { backgroundColor: '#16a34a', borderRadius: 10, padding: 13, alignItems: 'center', marginBottom: 10, flexDirection: 'row', justifyContent: 'center' }, componentId: 'btn-export-text' },
          React.createElement(MaterialIcons, { name: 'share', size: 20, color: '#fff', style: { marginRight: 8 } }),
          React.createElement(Text, { style: { color: '#fff', fontWeight: 'bold', fontSize: 14, textTransform: 'uppercase' } }, '📤 EXPORTAR / COMPARTIR TEXTO')
        ),
        React.createElement(TouchableOpacity, { onPress: handleExportWord, style: { backgroundColor: wordColor, borderRadius: 10, padding: 13, alignItems: 'center', marginBottom: 10, flexDirection: 'row', justifyContent: 'center' }, componentId: 'btn-word' },
          React.createElement(MaterialIcons, { name: 'description', size: 20, color: '#fff', style: { marginRight: 8 } }),
          React.createElement(Text, { style: { color: '#fff', fontWeight: 'bold', fontSize: 14, textTransform: 'uppercase' } }, Platform.OS === 'web' ? '💾 DESCARGAR WORD (.DOC)' : '💾 GUARDAR / COMPARTIR WORD')
        ),
        React.createElement(TouchableOpacity, { onPress: handleClear, style: { backgroundColor: 'transparent', borderWidth: 1, borderColor: dangerColor, borderRadius: 8, padding: 10, alignItems: 'center', marginBottom: 10 }, componentId: 'btn-clear' },
          React.createElement(Text, { style: { color: dangerColor, fontWeight: 'bold', fontSize: 12 } }, '🗑️  LIMPIAR TODO')
        )
      ),
      React.createElement(PickerModal, { visible: s.showPickerJef, title: 'Seleccionar Jefatura', options: JEFATURAS, selected: s.jefatura, onSelect: function(v) { s.setJefatura(v); s.setDependencia(''); if (v === 'Jefatura de Policia de Seguridad General Paz.') { s.setUfi(UFI_OPTIONS[1]); } else { s.setUfi(UFI_OPTIONS[0]); } }, onClose: function() { s.setShowPickerJef(false); } }),
      React.createElement(PickerModal, { visible: s.showPickerDep, title: 'Seleccionar Dependencia', options: deps4Jef, selected: s.dependencia, onSelect: s.setDependencia, onClose: function() { s.setShowPickerDep(false); } }),
      React.createElement(PickerModal, { visible: s.showPickerUfi, title: 'UFI Interviniendo', options: UFI_OPTIONS, selected: s.ufi, onSelect: s.setUfi, onClose: function() { s.setShowPickerUfi(false); } }),
      React.createElement(ImportModal, { visible: s.showImport, onClose: function() { s.setShowImport(false); }, onImport: handleImportData })
    );
  };
  // @end:FormScreen

  // @section:HistorialScreen @depends:[ThemeContext,EditContext,styles]
  var HistorialScreen = function(props) {
    var navigation = props.navigation;
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var editCtx = useContext(EditContext);
    var insets = useSafeAreaInsets();
    var queryResult = useQuery('reportes', {}, { column: 'created_at', ascending: false });
    var reportes = queryResult.data;
    var loading = queryResult.loading;
    var refetch = queryResult.refetch;
    var deleteMutation = useMutation('reportes', 'delete');
    var deleteMutate = deleteMutation.mutate;
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var scrollH = Platform.OS === 'web' ? (WIN_H - insets.top - insets.bottom - HEADER_HEIGHT) : undefined;
    var scrollStyle = Platform.OS === 'web' ? { height: scrollH, overflow: 'auto' } : { flex: 1 };

    var handleEdit = function(item) {
      editCtx.setReportToEdit(item);
      navigation.navigate('Formulario');
    };

    var handleDelete = function(item) {
      var doDelete = function() {
        deleteMutate({ id: item.id }).then(function() { refetch(); }).catch(function(e) {
          Platform.OS === 'web' ? window.alert('Error al eliminar: ' + e.message) : Alert.alert('Error', e.message);
        });
      };
      Platform.OS === 'web'
        ? (window.confirm('Eliminar este reporte?') && doDelete())
        : Alert.alert('Eliminar', 'Desea eliminar este reporte?', [{ text: 'Cancelar' }, { text: 'Eliminar', style: 'destructive', onPress: doDelete }]);
    };

    var renderItem = function(info) {
      var item = info.item;
      var stks = Array.isArray(item.clasificacion_delitos) ? item.clasificacion_delitos.join('') : '';
      var fechaDisplay = item.fecha_hecho ? (function() { var p = item.fecha_hecho.split('-'); return (p[2] || '--') + '/' + (p[1] || '--') + '/' + (p[0] || '----'); })() : '---';
      return React.createElement(View, { style: { backgroundColor: theme.colors.card, borderRadius: 10, padding: 14, marginBottom: 10, borderWidth: 1, borderColor: theme.colors.border }, componentId: 'hist-item-' + item.id },
        React.createElement(View, { style: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'flex-start', marginBottom: 6 } },
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(Text, { style: { color: theme.colors.accent, fontWeight: 'bold', fontSize: 13 } }, stks + ' LEF: ' + (item.lef_ara || 'S/LEF')),
            React.createElement(Text, { style: { color: theme.colors.textPrimary, fontSize: 12, marginTop: 2 }, numberOfLines: 2 }, item.caratula ? ('"' + item.caratula + '"') : 'Sin caratula')
          ),
          React.createElement(TouchableOpacity, { onPress: function() { handleDelete(item); }, style: { padding: 6 }, componentId: 'hist-delete-' + item.id },
            React.createElement(MaterialIcons, { name: 'delete-outline', size: 20, color: dangerColor })
          )
        ),
        React.createElement(View, { style: { flexDirection: 'row', flexWrap: 'wrap', gap: 6, marginBottom: 8 } },
          item.victima ? React.createElement(View, { style: { backgroundColor: '#1e3a5f', borderRadius: 4, paddingHorizontal: 8, paddingVertical: 3 } },
            React.createElement(Text, { style: { color: textSecondary, fontSize: 11 }, numberOfLines: 1 }, '👤 ' + item.victima.substring(0, 30) + (item.victima.length > 30 ? '...' : ''))
          ) : null,
          item.lugar_hecho ? React.createElement(View, { style: { backgroundColor: '#1e3a5f', borderRadius: 4, paddingHorizontal: 8, paddingVertical: 3 } },
            React.createElement(Text, { style: { color: textSecondary, fontSize: 11 }, numberOfLines: 1 }, '📍 ' + item.lugar_hecho.substring(0, 25) + (item.lugar_hecho.length > 25 ? '...' : ''))
          ) : null,
          fechaDisplay !== '---' ? React.createElement(View, { style: { backgroundColor: '#1e3a5f', borderRadius: 4, paddingHorizontal: 8, paddingVertical: 3 } },
            React.createElement(Text, { style: { color: textSecondary, fontSize: 11 } }, '📅 ' + fechaDisplay)
          ) : null
        ),
        React.createElement(TouchableOpacity, { onPress: function() { handleEdit(item); }, style: { backgroundColor: accentColor, borderRadius: 6, padding: 9, alignItems: 'center', flexDirection: 'row', justifyContent: 'center' }, componentId: 'hist-edit-' + item.id },
          React.createElement(MaterialIcons, { name: 'edit', size: 16, color: '#fff', style: { marginRight: 6 } }),
          React.createElement(Text, { style: { color: '#fff', fontWeight: 'bold', fontSize: 12 } }, 'EDITAR / PERICIA')
        )
      );
    };

    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.colors.background }, componentId: 'historial-screen' },
      React.createElement(View, { style: { backgroundColor: theme.colors.card, paddingTop: insets.top, height: HEADER_HEIGHT + insets.top, flexDirection: 'row', alignItems: 'center', paddingHorizontal: 14, borderBottomWidth: 1, borderBottomColor: theme.colors.border }, componentId: 'hist-header' },
        React.createElement(MaterialIcons, { name: 'history', size: 22, color: theme.colors.accent, style: { marginRight: 8 } }),
        React.createElement(Text, { style: { color: theme.colors.textPrimary, fontWeight: 'bold', fontSize: 16 }, componentId: 'hist-title' }, 'HISTORIAL DE REPORTES'),
        React.createElement(TouchableOpacity, { onPress: refetch, style: { marginLeft: 'auto', padding: 6 }, componentId: 'hist-refresh-btn' },
          React.createElement(MaterialIcons, { name: 'refresh', size: 20, color: theme.colors.textSecondary })
        )
      ),
      loading ? React.createElement(View, { style: { flex: 1, alignItems: 'center', justifyContent: 'center' }, componentId: 'hist-loading' },
        React.createElement(ActivityIndicator, { size: 'large', color: accentColor }),
        React.createElement(Text, { style: { color: textSecondary, marginTop: 12 } }, 'Cargando reportes...')
      ) : React.createElement(FlatList, {
        data: (reportes && reportes.length > 0) ? reportes : [],
        keyExtractor: function(item) { return item.id || String(Math.random()); },
        renderItem: renderItem,
        style: Object.assign({}, scrollStyle),
        contentContainerStyle: { paddingTop: 14, paddingBottom: scrollBottomPadding, paddingHorizontal: 12 },
        ListEmptyComponent: React.createElement(View, { style: { alignItems: 'center', justifyContent: 'center', paddingTop: 80 }, componentId: 'hist-empty' },
          React.createElement(MaterialIcons, { name: 'folder-open', size: 60, color: borderColor }),
          React.createElement(Text, { style: { color: textSecondary, fontSize: 16, fontWeight: 'bold', marginTop: 16 } }, 'Sin reportes guardados'),
          React.createElement(Text, { style: { color: textSecondary, fontSize: 13, marginTop: 8, textAlign: 'center' } }, 'Los reportes enviados por WhatsApp\nse guardaran aqui automaticamente')
        )
      })
    );
  };
  // @end:HistorialScreen

  // @section:styles @depends:[theme]
  var styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: backgroundColor },
    card: { backgroundColor: cardColor, borderRadius: 10, padding: 14, marginBottom: 10, borderWidth: 1, borderColor: borderColor },
    label: { color: textSecondary, fontSize: 11, fontWeight: 'bold', textTransform: 'uppercase', marginBottom: 4 },
    input: { backgroundColor: surfaceColor, color: textPrimary, borderRadius: 6, padding: 10, fontSize: 13, borderWidth: 1, borderColor: borderColor },
    row: { flexDirection: 'row', gap: 8 },
    title: { color: textPrimary, fontWeight: 'bold', fontSize: 16 },
    btnPrimary: { backgroundColor: accentColor, borderRadius: 10, padding: 14, alignItems: 'center' },
    btnText: { color: '#fff', fontWeight: 'bold', fontSize: 14 }
  });
  // @end:styles

  // @section:TabNavigator @depends:[FormScreen,HistorialScreen,navigation-setup,styles]
  var TabNavigator = function() {
    var insets = useSafeAreaInsets();
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    return React.createElement(View, { style: { flex: 1, width: '100%', height: '100%', overflow: 'hidden' } },
      React.createElement(Tab.Navigator, {
        screenOptions: {
          headerShown: false,
          tabBarStyle: {
            position: 'absolute', bottom: 0,
            height: Platform.OS === 'web' ? TAB_MENU_HEIGHT : TAB_MENU_HEIGHT + insets.bottom,
            paddingBottom: 0, borderTopWidth: 1, borderTopColor: borderColor,
            backgroundColor: cardColor
          },
          tabBarItemStyle: { padding: 0 },
          tabBarActiveTintColor: accentColor,
          tabBarInactiveTintColor: textSecondary
        }
      },
        React.createElement(Tab.Screen, {
          name: 'Formulario',
          component: FormScreen,
          options: {
            tabBarLabel: 'Nuevo Reporte',
            tabBarIcon: function(iconProps) { return React.createElement(MaterialIcons, { name: 'add-circle-outline', size: 24, color: iconProps.color }); }
          }
        }),
        React.createElement(Tab.Screen, {
          name: 'Historial',
          component: HistorialScreen,
          options: {
            tabBarLabel: 'Historial',
            tabBarIcon: function(iconProps) { return React.createElement(MaterialIcons, { name: 'history', size: 24, color: iconProps.color }); }
          }
        })
      )
    );
  };
  // @end:TabNavigator

  // @section:return @depends:[ThemeProvider,EditProvider,TabNavigator]
  return React.createElement(ThemeProvider, null,
    React.createElement(EditProvider, null,
      React.createElement(View, { style: { flex: 1, width: '100%', height: '100%' } },
        React.createElement(StatusBar, { barStyle: 'light-content', backgroundColor: backgroundColor }),
        React.createElement(TabNavigator)
      )
    )
  );
  // @end:return
};
return ComponentFunction;