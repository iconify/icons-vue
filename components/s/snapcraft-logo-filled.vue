<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/duy613baw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="duy613baw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:snapcraft-logo-filled" /></template>
