<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bg3jcdbcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bg3jcdbcn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-vert-end" /></template>
