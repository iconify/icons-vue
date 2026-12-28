<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gjtv5sbgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="gjtv5sbgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:webdriverio" /></template>
