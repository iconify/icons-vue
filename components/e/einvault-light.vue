<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eqbvht5pc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="eqbvht5pc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:einvault-light" /></template>
