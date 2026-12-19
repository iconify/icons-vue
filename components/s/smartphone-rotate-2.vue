<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o8b8nd3ej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o8b8nd3ej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-rotate-2" /></template>
