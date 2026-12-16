<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h7d-tbbea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h7d-tbbea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-plus" /></template>
