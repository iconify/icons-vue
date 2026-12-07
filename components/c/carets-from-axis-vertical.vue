<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b3c34zs0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b3c34zs0s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:carets-from-axis-vertical" /></template>
