<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t9k388b7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t9k388b7s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sidebar-menu" /></template>
