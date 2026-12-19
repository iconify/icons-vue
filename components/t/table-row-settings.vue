<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbn7l0bus.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbn7l0bus"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-row-settings" /></template>
