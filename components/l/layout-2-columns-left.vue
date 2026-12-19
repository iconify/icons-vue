<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v_5mghx8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v_5mghx8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-columns-left" /></template>
