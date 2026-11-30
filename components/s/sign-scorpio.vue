<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z9mio0boh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z9mio0boh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-scorpio" /></template>
