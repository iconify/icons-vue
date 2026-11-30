<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bxydvmbwg.css';
import '../../css/p/p8wmj2bct.css';
import '../../css/i/ias1u2bbq.css';
import '../../css/o/oyjqk5bct.css';
import '../../css/w/wmkfppbjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bxydvmbwg"/><path class="p8wmj2bct"/><path class="ias1u2bbq"/><path class="oyjqk5bct"/><path class="wmkfppbjl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:globe-plus" /></template>
