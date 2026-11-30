<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vh6jr_4ou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vh6jr_4ou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lucia-logo-filled" /></template>
