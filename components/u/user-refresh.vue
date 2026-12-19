<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r42a8c_sb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r42a8c_sb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-refresh" /></template>
