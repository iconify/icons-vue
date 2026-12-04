<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b3wwn-boh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="b3wwn-boh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:betterstack-wordmark" /></template>
