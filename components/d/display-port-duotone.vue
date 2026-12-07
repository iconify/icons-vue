<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/hq_be8hjj.css';
import '../../css/b/bj4rz8bto.css';
import '../../css/z/zkvryqq6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hq_be8hjj"/><path class="bj4rz8bto"/><path class="zkvryqq6n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:display-port-duotone" /></template>
