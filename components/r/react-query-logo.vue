<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/boiy3wqyq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="boiy3wqyq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:react-query-logo" /></template>
