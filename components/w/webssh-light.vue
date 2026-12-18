<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bg_m8lbpc.css';
import '../../css/l/lt-ugqu1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="bg_m8lbpc"/><path class="lt-ugqu1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:webssh-light" /></template>
