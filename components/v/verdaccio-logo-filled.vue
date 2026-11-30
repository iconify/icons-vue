<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g4vtfkmvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g4vtfkmvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:verdaccio-logo-filled" /></template>
