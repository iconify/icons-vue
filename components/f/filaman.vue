<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pnp7p-ftn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pnp7p-ftn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:filaman" /></template>
