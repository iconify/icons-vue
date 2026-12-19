<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b--305hyd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b--305hyd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-dashboard-2" /></template>
