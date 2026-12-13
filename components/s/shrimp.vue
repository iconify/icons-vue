<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pj8ey9-zt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pj8ey9-zt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shrimp" /></template>
