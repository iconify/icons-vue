<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xdkpg3wgy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xdkpg3wgy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jamstack-logo-filled" /></template>
