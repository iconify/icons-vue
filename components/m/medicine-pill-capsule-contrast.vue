<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/an8crhbox.css';
import '../../css/u/u0_w11f4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="an8crhbox"/><path class="u0_w11f4a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medicine-pill-capsule-contrast" /></template>
