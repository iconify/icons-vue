<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/f/f_lg2lbcd.css';
import '../../css/j/j5140oaqb.css';
import '../../css/g/gq1b-ac7d.css';
import '../../css/l/lliajzfla.css';
import '../../css/m/m3zvokbdv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="f_lg2lbcd"/><path class="j5140oaqb"/></g><path class="gq1b-ac7d"/><path class="lliajzfla"/><path class="m3zvokbdv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-add-duotone" /></template>
