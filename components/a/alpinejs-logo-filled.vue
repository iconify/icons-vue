<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjbv9x1dk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rjbv9x1dk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alpinejs-logo-filled" /></template>
