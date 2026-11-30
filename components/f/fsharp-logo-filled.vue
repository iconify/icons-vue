<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z23c4bbnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z23c4bbnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fsharp-logo-filled" /></template>
