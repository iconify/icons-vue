<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mxm5xdbkb.css';
import '../../css/d/dfhb8ebdt.css';
import '../../css/o/okdo0se-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="mxm5xdbkb"/><path class="dfhb8ebdt"/><path class="okdo0se-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:longhorn" /></template>
