<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k668ldb3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k668ldb3o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-code" /></template>
