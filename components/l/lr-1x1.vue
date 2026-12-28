<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g1jekhbjl.css';
import '../../css/m/msm_2whpa.css';
import '../../css/t/tm7wsfg9d.css';
import '../../css/u/uj42of8nz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="g1jekhbjl"/><path class="msm_2whpa"/><path class="tm7wsfg9d"/><path class="uj42of8nz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:lr-1x1" /></template>
