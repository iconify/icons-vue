<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/ji48sd5bc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ji48sd5bc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gtk-logo-filled" /></template>
