<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/nr-ofac1o.css';
import '../../css/k/k9zaw8b0t.css';
import '../../css/h/ha-4avb9m.css';
import '../../css/n/n2umvp_3z.css';
import '../../css/y/ysxhrrbsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="nr-ofac1o"/><path class="k9zaw8b0t wm-k"/><path class="ha-4avb9m wm-a"/><path class="n2umvp_3z wm-k"/><path class="wm-a ysxhrrbsh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:forklift-sketch" /></template>
