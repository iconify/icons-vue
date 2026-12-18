<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l8_jdtj6l.css';
import '../../css/z/zsrfa4b-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l8_jdtj6l"/><path clip-rule="evenodd" class="zsrfa4b-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-copied-duo-solid" /></template>
