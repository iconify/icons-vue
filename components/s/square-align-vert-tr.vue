<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_6wjnwco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b_6wjnwco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-vert-tr" /></template>
