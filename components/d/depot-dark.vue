<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivr369bye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":210,"height":210};
const content = `<path class="ivr369bye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:depot-dark" /></template>
