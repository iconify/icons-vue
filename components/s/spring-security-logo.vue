<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o7bu9-b1f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o7bu9-b1f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spring-security-logo" /></template>
