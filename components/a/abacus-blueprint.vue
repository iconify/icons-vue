<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/v/v3y_pjwzg.css';
import '../../css/x/xurpiib7h.css';
import '../../css/k/kn5pvxjgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="v3y_pjwzg wm-deco"/><path class="wm-deco xurpiib7h"/><path class="kn5pvxjgd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:abacus-blueprint" /></template>
