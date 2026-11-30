<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n2fmr7jnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n2fmr7jnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:adafruit-logo" /></template>
