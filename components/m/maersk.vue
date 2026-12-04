<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bi12bsetm.css';
import '../../css/b/bwmb-18ir.css';
import '../../css/c/cq8ecy7ue.css';
import '../../css/h/h455-_b3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":135,"height":31};
const content = `<g class="bi12bsetm"><path class="bwmb-18ir"/><path class="cq8ecy7ue"/><path class="h455-_b3h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:maersk" /></template>
