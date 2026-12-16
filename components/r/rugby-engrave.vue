<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hrkylnjhg.css';
import '../../css/v/v1ro_hgvs.css';
import '../../css/e/ekb3pxpsx.css';
import '../../css/o/o64ibpbki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hrkylnjhg wm-k"/><path class="v1ro_hgvs wm-shadow"/><path class="ekb3pxpsx wm-k"/><path class="o64ibpbki wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rugby-engrave" /></template>
