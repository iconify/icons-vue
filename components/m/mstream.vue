<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tk4z7ub6i.css';
import '../../css/p/pmcsz7wcc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="tk4z7ub6i"/><path class="pmcsz7wcc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mstream" /></template>
