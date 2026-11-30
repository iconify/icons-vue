<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afl_o7bat.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afl_o7bat"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:digitalocean-logo-filled" /></template>
