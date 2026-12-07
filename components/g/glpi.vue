<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy5q6nb3c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="oy5q6nb3c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:glpi" /></template>
