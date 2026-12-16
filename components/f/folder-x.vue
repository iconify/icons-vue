<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzlvbq1zw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzlvbq1zw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:folder-x" /></template>
