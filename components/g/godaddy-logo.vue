<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjw-nqrsb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjw-nqrsb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:godaddy-logo" /></template>
