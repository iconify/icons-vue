<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jw59in8yp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jw59in8yp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-flow-top" /></template>
