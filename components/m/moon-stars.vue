<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mko4882fh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mko4882fh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-stars" /></template>
