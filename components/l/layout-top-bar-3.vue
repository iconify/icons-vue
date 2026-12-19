<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvp944gkx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvp944gkx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-top-bar-3" /></template>
