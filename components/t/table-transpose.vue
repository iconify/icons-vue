<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rs5paglhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rs5paglhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-transpose" /></template>
