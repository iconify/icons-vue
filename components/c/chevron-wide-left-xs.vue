<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mah1fmdjf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mah1fmdjf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-left-xs" /></template>
