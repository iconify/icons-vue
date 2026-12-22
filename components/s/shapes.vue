<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/q/q8yme8c2w.css';
import '../../css/g/gcd5-qxvl.css';
import '../../css/t/tkto-6bxc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="q8yme8c2w"/><path class="gcd5-qxvl"/><path class="tkto-6bxc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:shapes" /></template>
