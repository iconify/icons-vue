<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5mnn-bbp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y5mnn-bbp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-forward-slash" /></template>
