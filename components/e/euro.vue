<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxqg0kb-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pxqg0kb-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:euro" /></template>
