<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3p49psku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x3p49psku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:cloud-drizzle" /></template>
