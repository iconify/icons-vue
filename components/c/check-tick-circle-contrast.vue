<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy3iymb7t.css';
import '../../css/p/p1rxw5qph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oy3iymb7t"/><path class="p1rxw5qph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-circle-contrast" /></template>
