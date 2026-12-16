<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ylnqo95tu.css';
import '../../css/u/uyr0swb6p.css';
import '../../css/r/r1ci51bse.css';
import '../../css/l/l9osf7bkp.css';
import '../../css/b/berq50b4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ylnqo95tu"/><path class="uyr0swb6p wm-a"/><path class="r1ci51bse wm-s"/><path class="l9osf7bkp"/><path class="berq50b4u wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toaster-duo" /></template>
