<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uflyc_jgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uflyc_jgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-table-3" /></template>
