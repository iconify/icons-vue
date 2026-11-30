<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/civ3mpkqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="civ3mpkqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:embarcadero-logo-filled" /></template>
