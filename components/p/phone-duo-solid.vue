<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d7c-z6_6e.css';
import '../../css/e/eivnb-q9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d7c-z6_6e"/><path class="eivnb-q9n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:phone-duo-solid" /></template>
