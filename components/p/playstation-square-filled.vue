<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vf9fn7zpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vf9fn7zpo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:playstation-square-filled" /></template>
