<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ope_2mbqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ope_2mbqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-ccw-pound" /></template>
