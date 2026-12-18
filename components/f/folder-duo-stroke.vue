<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwrerl36a.css';
import '../../css/s/s7pkstbec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwrerl36a"/><path class="s7pkstbec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:folder-duo-stroke" /></template>
