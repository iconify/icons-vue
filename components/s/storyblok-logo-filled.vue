<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/avgjqpbue.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="avgjqpbue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:storyblok-logo-filled" /></template>
