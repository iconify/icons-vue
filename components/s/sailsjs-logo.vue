<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cte54ob6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cte54ob6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sailsjs-logo" /></template>
