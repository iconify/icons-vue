<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x05_cim6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x05_cim6h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:inertia-logo-filled" /></template>
