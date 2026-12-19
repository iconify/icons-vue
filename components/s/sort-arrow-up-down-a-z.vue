<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lvadpr7gx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lvadpr7gx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-up-down-a-z" /></template>
