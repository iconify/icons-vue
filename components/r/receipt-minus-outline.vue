<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ik1skjm5h.css';
import '../../css/d/dkh97hbui.css';
import '../../css/z/zjc1hef7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ik1skjm5h"/><path class="dkh97hbui"/><path class="zjc1hef7l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-minus-outline" /></template>
