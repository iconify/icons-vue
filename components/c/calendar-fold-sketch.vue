<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jvqktm8aq.css';
import '../../css/j/jsmawob_g.css';
import '../../css/l/lb9bkdw0o.css';
import '../../css/u/u97-kzb8d.css';
import '../../css/f/fbsm5j6wu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jvqktm8aq"/><path class="jsmawob_g wm-k"/><path class="lb9bkdw0o wm-a"/><path class="u97-kzb8d wm-k"/><path class="fbsm5j6wu wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-fold-sketch" /></template>
