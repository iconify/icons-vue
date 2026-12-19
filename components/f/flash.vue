<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/b/bcidtwo-b.css';
import '../../css/e/e21l9lblv.css';
import '../../css/r/rq2c39pdy.css';
import '../../css/e/ed0rbu8on.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="bcidtwo-b"/><path class="e21l9lblv"/><path class="rq2c39pdy"/><path class="ed0rbu8on"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:flash" /></template>
