<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lt6so2ixe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lt6so2ixe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-angular-5" /></template>
