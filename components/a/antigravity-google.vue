<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/it_8ufy5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":207,"height":207};
const content = `<path class="it_8ufy5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:antigravity-google" /></template>
