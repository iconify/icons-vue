<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b38hvi-jf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b38hvi-jf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:robot-2" /></template>
