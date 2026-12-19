<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lddbffqgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lddbffqgx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-concave-horiz" /></template>
