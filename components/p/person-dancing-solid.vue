<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/evfvebcie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="evfvebcie wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-dancing-solid" /></template>
