<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/u/u04-kfb0b.css';
import '../../css/a/ax-czneff.css';
import '../../css/f/f_lg2lbcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="fj-6xh4wb"><path class="u04-kfb0b"/><path class="ax-czneff"/></g><path class="f_lg2lbcd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-add-twotone" /></template>
