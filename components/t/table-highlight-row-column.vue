<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o02bylqll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o02bylqll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-highlight-row-column" /></template>
