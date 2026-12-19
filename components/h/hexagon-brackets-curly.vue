<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j6h0cvb8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j6h0cvb8i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-brackets-curly" /></template>
