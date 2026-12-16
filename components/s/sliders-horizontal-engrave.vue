<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/euaplsu-y.css';
import '../../css/s/s4hstrbbl.css';
import '../../css/o/okqyvybqd.css';
import '../../css/q/qgavf1b6d.css';
import '../../css/k/krarszb5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="euaplsu-y wm-k"/><path class="s4hstrbbl wm-a"/><path class="okqyvybqd wm-shadow"/><path class="qgavf1b6d wm-k"/><path class="krarszb5f wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sliders-horizontal-engrave" /></template>
