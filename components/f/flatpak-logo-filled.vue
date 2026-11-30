<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/stp72s52i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="stp72s52i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flatpak-logo-filled" /></template>
