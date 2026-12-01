<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-qb7ab7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-qb7ab7k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layout-bottombar-inactive-filled" /></template>
