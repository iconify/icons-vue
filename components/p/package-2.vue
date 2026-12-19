<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vn-2h7_fm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vn-2h7_fm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:package-2" /></template>
