<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vnucx9b9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vnucx9b9h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:thymeleaf-logo-filled" /></template>
