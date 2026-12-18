<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kotufo0io.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kotufo0io"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tv" /></template>
