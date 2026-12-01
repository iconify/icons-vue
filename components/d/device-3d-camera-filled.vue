<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wawufqbml.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wawufqbml"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-3d-camera-filled" /></template>
