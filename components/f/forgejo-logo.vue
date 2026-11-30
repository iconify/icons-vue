<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sx1mn_b4j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sx1mn_b4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:forgejo-logo" /></template>
