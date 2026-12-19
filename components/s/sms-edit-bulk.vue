<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xvm-3ccxy.css';
import '../../css/r/rbn6kkbvm.css';
import '../../css/i/i6mu0490h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xvm-3ccxy"/><path class="rbn6kkbvm"/><path class="i6mu0490h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sms-edit-bulk" /></template>
