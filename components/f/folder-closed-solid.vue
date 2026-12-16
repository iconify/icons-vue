<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5h-et_kz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5h-et_kz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-closed-solid" /></template>
