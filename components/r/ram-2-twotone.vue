<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p6wa3hbsn.css';
import '../../css/r/rsfajjbaj.css';
import '../../css/i/ivbjo9byy.css';
import '../../css/n/ne8lc8ayb.css';
import '../../css/p/podvg3bmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p6wa3hbsn"/><path class="rsfajjbaj"/><path class="ivbjo9byy"/><path class="ne8lc8ayb"/><path class="podvg3bmv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ram-2-twotone" /></template>
