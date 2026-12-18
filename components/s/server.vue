<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ahm8lab8d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ahm8lab8d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:server" /></template>
