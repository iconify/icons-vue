<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcs_hn9tf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jcs_hn9tf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nextdns-logo" /></template>
