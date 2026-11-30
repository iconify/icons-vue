<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qpm6s_j-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qpm6s_j-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elm-logo-filled" /></template>
