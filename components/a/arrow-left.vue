<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sj5odtb9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sj5odtb9i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-left" /></template>
