<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l8y9abbvl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l8y9abbvl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pokeball-filled" /></template>
