<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdh9cibse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdh9cibse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clock-refresh-ccw" /></template>
