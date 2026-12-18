<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6ero9b0r.css';
import '../../css/s/s9dapvbap.css';
import '../../css/r/r1i0xrbtx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6ero9b0r"/><path class="s9dapvbap"/><path class="r1i0xrbtx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-plus-solid" /></template>
