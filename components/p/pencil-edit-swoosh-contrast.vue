<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uif3ozb8p.css';
import '../../css/t/t18ho3i3p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uif3ozb8p"/><path class="t18ho3i3p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-swoosh-contrast" /></template>
