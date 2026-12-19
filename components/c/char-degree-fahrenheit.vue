<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_6ow2k1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i_6ow2k1n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-degree-fahrenheit" /></template>
