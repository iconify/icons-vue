<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/who_s_bki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="who_s_bki"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spring-security-logo-filled" /></template>
