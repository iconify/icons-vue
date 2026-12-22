<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/upd__1ber.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="upd__1ber"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:crio" /></template>
