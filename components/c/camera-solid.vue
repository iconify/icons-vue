<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vdy6zqbof.css';
import '../../css/l/lnfserj5n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vdy6zqbof"/><path clip-rule="evenodd" class="lnfserj5n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:camera-solid" /></template>
