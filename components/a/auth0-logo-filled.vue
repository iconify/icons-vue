<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/exgglhb3s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="exgglhb3s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:auth0-logo-filled" /></template>
