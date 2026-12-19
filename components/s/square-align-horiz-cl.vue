<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/su-3s5b8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="su-3s5b8t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-horiz-cl" /></template>
