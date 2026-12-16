<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fk5n5yg7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fk5n5yg7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:audio-to-music-solid" /></template>
